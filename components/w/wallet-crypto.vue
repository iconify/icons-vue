<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l3pkqlbtc.css';
import '../../css/f/f62w_dbds.css';
import '../../css/u/ui56xqgkr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l3pkqlbtc"/><path class="f62w_dbds"/><path class="ui56xqgkr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wallet-crypto" /></template>
