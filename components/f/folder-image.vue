<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrfkiabvu.css';
import '../../css/i/ifbg6hbmw.css';
import '../../css/i/i5ah86btu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wrfkiabvu"/><path class="ifbg6hbmw"/><circle class="i5ah86btu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:folder-image" /></template>
