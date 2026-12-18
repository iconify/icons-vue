<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gd_jwtsda.css';
import '../../css/b/bn2z29b7e.css';
import '../../css/k/kg9uhxr2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gd_jwtsda"/><path class="bn2z29b7e"/><path class="kg9uhxr2e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:folder-remove" /></template>
