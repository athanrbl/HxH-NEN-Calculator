<script lang="js">
/*eslint-disable*/
export default {
    methods: {
        debtcalc() {
            const auraValue = parseFloat(document.getElementById('debtaura').value) || 0;
            const isEmissionUse = document.getElementById('emissionuse').checked;
            const result = isEmissionUse ? (auraValue - 0.1) * 1.10 : auraValue * 1.10;
            document.querySelector('output[name="debt"]').textContent = result.toFixed(1);
            return result;
        },
        powerspd() {
            const powerValue = parseFloat(document.getElementById('maxstrpower').value) || 0;
            const nocontrolChecked = document.getElementById('maxstrnocontrol')?.checked || false;
            const nohomingChecked = document.getElementById('maxstrnohoming')?.checked || false;
            const multiplier = (nocontrolChecked ? 1.05 : 1) * (nohomingChecked ? 1.05 : 1);
            const result = 65 * powerValue * multiplier;
            document.querySelector('output[name="maxstrpowerspd"]').textContent = result.toFixed(2);
            return result;
        },
        emitspd() {
            const outputValue = parseFloat(document.getElementById('maxemoutput').value) || 0;
            const nocontrolChecked = document.getElementById('maxemnocontrol')?.checked || false;
            const nohomingChecked = document.getElementById('maxemnohoming')?.checked || false;
            const multiplier = (nocontrolChecked ? 1.05 : 1) * (nohomingChecked ? 1.05 : 1);
            const result = 65 * outputValue * multiplier;
            document.querySelector('output[name="maxemitspd"]').textContent = result.toFixed(2);
            return result;
        },
        enhancementValue() {
            return parseFloat(document.querySelector('output[name="ENHAAP"]').textContent) || 0;
        },
        enhancementCalc() {
            const aapValue = parseFloat(document.getElementById('aap').value) || 0;
            const enhancementPercent = parseFloat(document.getElementById('enhpercent').value) || 0;
            document.querySelector('output[name="ENHAAP"]').textContent = (aapValue * (enhancementPercent / 100)).toFixed(2);
            this.apcalc();
            this.dpcalc();
        },
        apcalc() {
            const powerValue = parseFloat(document.getElementById('appower').value) || 0;
            const outputValue = parseFloat(document.getElementById('apoutput').value) || 0;
            const enhancement = document.getElementById('apenhancement').checked ? this.enhancementValue() : 0;
            const multiplier = document.getElementById('apko').checked ? 2 : (document.getElementById('apryu').checked ? 1.2 : 1);
            const result = (powerValue + outputValue + enhancement) * multiplier;
            document.querySelector('output[name="AP"]').textContent = result.toFixed(2);
        },
        dpcalc() {
            const agilityValue = parseFloat(document.getElementById('dpagility').value) || 0;
            const controlValue = parseFloat(document.getElementById('dpcontrol').value) || 0;
            const enhancement = document.getElementById('dpenhancement').checked ? this.enhancementValue() : 0;
            const ken = document.getElementById('dpken').checked ? 1.2 : 1;
            const result = ((agilityValue + controlValue) + enhancement) * ken;
            document.querySelector('output[name="DP"]').textContent = result.toFixed(2);
        },
        toggleExclusive(selectedId, otherId) {
            const selected = document.getElementById(selectedId);
            const other = document.getElementById(otherId);
            if (selected.checked) {
                other.checked = false;
            }
            this.apcalc();
        },
        mphcalc(event) {
            const milesInput = document.getElementById('mphcalcmiles');
            const speedInput = document.getElementById('mphcalcmilesph');
            const secondsInput = document.getElementById('mphcalc');
            const miles = parseFloat(milesInput.value);
            const speed = parseFloat(speedInput.value);
            const seconds = parseFloat(secondsInput.value);
            const hasMiles = Number.isFinite(miles) && miles > 0;
            const hasSpeed = Number.isFinite(speed) && speed > 0;
            const hasSeconds = Number.isFinite(seconds) && seconds > 0;
            const timeInHours = seconds / 3600;

            if (event.target === secondsInput && !hasMiles && hasSpeed && hasSeconds) {
                milesInput.value = (speed * timeInHours).toFixed(2);
            } else if (event.target === secondsInput && hasMiles && !hasSpeed && hasSeconds) {
                speedInput.value = (miles / timeInHours).toFixed(2);
            } else if (event.target !== secondsInput && hasMiles && hasSpeed) {
                secondsInput.value = ((miles / speed) * 3600).toFixed(1);
            } else if (hasMiles && !hasSpeed && hasSeconds) {
                speedInput.value = (miles / timeInHours).toFixed(2);
            } else if (!hasMiles && hasSpeed && hasSeconds) {
                milesInput.value = (speed * timeInHours).toFixed(2);
            }

            const displayedSeconds = parseFloat(secondsInput.value);
            if (Number.isFinite(displayedSeconds) && displayedSeconds > 0) {
                document.querySelector('output[name="mphcalcdisplay"]').textContent = ` ${displayedSeconds.toFixed(1)} seconds OR ${(displayedSeconds / 60).toFixed(1)} minutes OR ${(displayedSeconds / 3600).toFixed(2)} hours OR ${(displayedSeconds / 86400).toFixed(4)} days`;
            }
        }
    },
    mounted() {
        window.debtcalc = this.debtcalc.bind(this);
        window.powerspd = this.powerspd.bind(this);
        window.emitspd = this.emitspd.bind(this);
    }
}
</script>

<template>
    <hr>
    <div class="container">
        <h1>Generic Calculations</h1>
        <form id="MAPCALC" oninput="MAP.value=parseFloat(PAP.value) * 100">
            <h2>MAP Calculator</h2>
            <input id="PAP" type="number" value="" placeholder="PAP"> x 100 = 
            <output name="MAP" for="PAP mapoutput"></output> MAP
        </form>
        <form id="APCALC" @input="apcalc">
            <h2>AP Calculator</h2>
            (<input id="appower" type="number" value="" placeholder="power"> + 
            <input id="apoutput" type="number" value="" placeholder="output">) + 
            <input id="apenhancement" type="checkbox">
            <label for="apenhancement">Enhancement</label> x
            <input id="apryu" type="checkbox" @change="toggleExclusive('apryu', 'apko')">
            <label for="apryu">Ryu</label> OR
            <input id="apko" type="checkbox" @change="toggleExclusive('apko', 'apryu')">
            <label for="apko">Ko</label> =
            <output name="AP" for="appower apoutput"></output> AP
        </form>
        <form id="DPCALC" @input="dpcalc">
            <h2>DP Calculator</h2>
            <input id="dpagility" type="number" value="" placeholder="agility"> + 
            <input id="dpcontrol" type="number" value="" placeholder="control"> + 
            <input id="dpenhancement" type="checkbox">
            <label for="dpenhancement">Enhancement</label> x 
            <input id="dpken" type="checkbox">
            <label for="dpken">Ken</label> =
            <output name="DP" for="dpagility dpcontrol"></output> DP
        </form>
        <form id="ENHAAP" @input="enhancementCalc">
            <h2>AAP Enhancement Calculator</h2>
            <input id="aap" type="number" value="" placeholder="AAP"> x 
            <input id="enhpercent" type="number" value="" placeholder="Enhancement % number"> = 
            <output name="ENHAAP" for="aap enhpercent"></output> AAP
        </form>
    </div>
    <hr>
    <div id="samuelplerre" class="container">
        <h1>Samuel Plerre Calculations</h1>
        <form id="DEBT" oninput="debtcalc()">
            <h2>Debt Calculator</h2>
            <input id="debtaura" type="number" value="" placeholder="aura"> x 1.10 + 
            <input id="emissionuse" type="checkbox" v-model="checked">
            <label for="emissionuse">Emission Shot</label> = 
            <output name="debt" for="debtaura"></output> Aura Debt
        </form>
        <form id="TPCOIN" oninput="auracost.value = (0.002 * parseFloat(tpmiles.value) * parseFloat(tpmph.value)).toFixed(3)">
            <h2>Teleport Coin Aura Cost</h2>
            <input id="tpmiles" type="number" value="" placeholder="miles"> + 
            <input id="tpmph" type="number" value="" placeholder="miles per hour (mph)"> = 
            <output name="auracost" for="tpmiles tpmph"></output> Aura
        </form>
        <form id="STARCOIN" oninput="auracost.value = (0.002 * (parseFloat(starmiles.value) + Math.sqrt(parseFloat(starmiles.value) * parseFloat(starmiles.value) + 4 * 4)) * (parseFloat(starmph.value) / 7)).toFixed(3)">
            <h2>Star Coin Aura Cost</h2>
            <input id="starmiles" type="number" value="" placeholder="miles"> + 
            <input id="starmph" type="number" value="" placeholder="miles per hour (mph)"> = 
            <output name="auracost" for="starmiles starmph"></output> Aura
        </form>
        <form id="EMITSPEED" oninput="emitspd()">
            <h2>Maximum Emission Speed</h2>
            65 MPH x 
            <input id="maxemoutput" type="number" value="" placeholder="output"> x 
            <input id="maxemnocontrol" type="checkbox" v-model="checked">
            <label for="maxemnocontrol">coin manipulation</label> x 
            <input id="maxemnohoming" type="checkbox" v-model="checked">
            <label for="maxemnohoming">coin homing</label> = 
            <output name="maxemitspd" for="maxemoutput"></output> MPH
        </form>
        <form id="STRSPEED" oninput="powerspd()">
            <h2>Maximum Strength Speed</h2>
            65 MPH x 
            <input id="maxstrpower" type="number" value="" placeholder="power"> x 
            <input id="maxstrnocontrol" type="checkbox" v-model="checked">
            <label for="maxstrnocontrol">coin manipulation</label> x 
            <input id="maxstrnohoming" type="checkbox" v-model="checked">
            <label for="maxstrnohoming">coin homing</label> = 
            <output name="maxstrpowerspd" for="maxstrpower"></output> MPH
        </form>
        <form id="MPHTIMECALC" @input="mphcalc">
            <h2>Coin Travel Speed</h2>
            <input id="mphcalcmiles" type="number" value="" placeholder="miles"> / 
            <input id="mphcalcmilesph" type="number" value="" placeholder="miles per hour (mph)"> = 
            <input id="mphcalc" type="number" value="" placeholder="time in seconds">
            <output name="mphcalcdisplay" for="mphcalc"></output> 
        </form>
        <form id="FEETTOMILES" oninput="miles.value = (parseFloat(feet.value) / 5280).toFixed(2)">
            <h2>Feet to Miles</h2>
            <input id="feet" type="number" value="" placeholder="feet"> / 5280 =
            <output name="miles" for="feet"></output> miles
        </form>
    </div>
    <hr>
</template>

<style scoped>
.container {
    display: grid;
    grid-template-rows: 1fr;
    max-width: 1000px;
    margin: 0 auto;
}

hr {
    margin: 2%;
}

output {
  display: inline;
}

form {
    display: block;
    block-size: 80%;
}
</style>