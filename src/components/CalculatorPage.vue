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
        <form id="MAPCALC" oninput="MAP.value=parseInt(PAP.value) * 100">
            <h2>MAP Calculator</h2>
            <input id="PAP" type="number" value="" placeholder="PAP"> x 100 = 
            <output name="MAP" for="PAP mapoutput"></output>
        </form>
        <form id="APCALC" oninput="AP.value=parseInt(appower.value)+parseInt(apoutput.value)">
            <h2>AP Calculator</h2>
            <input id="appower" type="number" value="" placeholder="power"> + 
            <input id="apoutput" type="number" value="" placeholder="output"> = 
            <output name="AP" for="appower apoutput"></output>
        </form>
        <form id="DPCALC" oninput="DP.value=parseInt(dpagility.value)+parseInt(dpcontrol.value)">
            <h2>DP Calculator</h2>
            <input id="dpagility" type="number" value="" placeholder="agility"> + 
            <input id="dpcontrol" type="number" value="" placeholder="control"> = 
            <output name="DP" for="dpagility dpcontrol"></output>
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
            <output name="debt" for="debtaura"></output>
        </form>
        <form id="TPCOIN" oninput="auracost.value = (0.002 * parseFloat(tpmiles.value) * parseFloat(tpmph.value)).toFixed(3)">
            <h2>Teleport Coin Aura Cost</h2>
            <input id="tpmiles" type="number" value="" placeholder="miles"> + 
            <input id="tpmph" type="number" value="" placeholder="miles per hour (mph)"> = 
            <output name="auracost" for="tpmiles tpmph"></output>
        </form>
        <form id="STARCOIN" oninput="auracost.value = (0.002 * (parseFloat(starmiles.value) + Math.sqrt(parseFloat(starmiles.value) * parseFloat(starmiles.value) + 4 * 4)) * (parseFloat(starmph.value) / 7)).toFixed(3)">
            <h2>Star Coin Aura Cost</h2>
            <input id="starmiles" type="number" value="" placeholder="miles"> + 
            <input id="starmph" type="number" value="" placeholder="miles per hour (mph)"> = 
            <output name="auracost" for="starmiles starmph"></output>
        </form>
        <form id="EMITSPEED" oninput="emitspd()">
            <h2>Maximum Emission Speed</h2>
            65 MPH x 
            <input id="maxemoutput" type="number" value="" placeholder="output"> x 
            <input id="maxemnocontrol" type="checkbox" v-model="checked">
            <label for="maxemnocontrol">coin manipulation</label> x 
            <input id="maxemnohoming" type="checkbox" v-model="checked">
            <label for="maxemnohoming">coin homing</label> = 
            <output name="maxemitspd" for="maxemoutput"></output>
        </form>
        <form id="STRSPEED" oninput="powerspd()">
            <h2>Maximum Strength Speed</h2>
            65 MPH x 
            <input id="maxstrpower" type="number" value="" placeholder="power"> x 
            <input id="maxstrnocontrol" type="checkbox" v-model="checked">
            <label for="maxstrnocontrol">coin manipulation</label> x 
            <input id="maxstrnohoming" type="checkbox" v-model="checked">
            <label for="maxstrnohoming">coin homing</label> = 
            <output name="maxstrpowerspd" for="maxstrpower"></output>
        </form>
        <form id="MPHTIMECALC" oninput="mphcalc.value = ((parseFloat(mphcalcmiles.value) / parseFloat(mphcalcmilesph.value)) * 60).toFixed(1) + ' minutes OR ' + ((parseFloat(mphcalcmiles.value) / parseFloat(mphcalcmilesph.value))).toFixed(2) + ' hours OR ' + ((parseFloat(mphcalcmiles.value) / parseFloat(mphcalcmilesph.value))/24).toFixed(4) + ' days'">
            <h2>Coin Travel Speed</h2>
            <input id="mphcalcmiles" type="number" value="" placeholder="miles"> / 
            <input id="mphcalcmilesph" type="number" value="" placeholder="miles per hour (mph)"> = 
            <output name="mphcalc" for="mphcalcmiles mphcalcmilesph"></output>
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