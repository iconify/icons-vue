<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r9cjmwpnb.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/a/aduzuqbhm.css';
import '../../css/b/btqvctb1d.css';
import '../../css/u/umftouben.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r9cjmwpnb"/><g class="n52mgrb1s"><path class="aduzuqbhm"/><path class="btqvctb1d"/><path class="umftouben"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:atom-twotone" /></template>
