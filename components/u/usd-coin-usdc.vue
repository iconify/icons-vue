<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g9fh5bc3j.css';
import '../../css/q/q7qe77g2f.css';
import '../../css/x/x0971lbup.css';
import '../../css/u/u045w5bnz.css';
import '../../css/l/lnjz3abtl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g9fh5bc3j"/><path class="q7qe77g2f"/><path class="x0971lbup"/><path class="u045w5bnz"/><path class="lnjz3abtl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:usd-coin-usdc" /></template>
