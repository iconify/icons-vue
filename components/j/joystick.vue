<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mt0mtjbtc.css';
import '../../css/d/dnz45mmtj.css';
import '../../css/b/bnlrkh8tu.css';
import '../../css/s/s8uosgbvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mt0mtjbtc"/><path class="dnz45mmtj"/><path class="bnlrkh8tu"/><path class="s8uosgbvs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:joystick" /></template>
