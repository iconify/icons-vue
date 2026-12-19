<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o0e00-b2f.css';
import '../../css/d/d6jc_y31t.css';
import '../../css/c/ce5b6prym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o0e00-b2f"/><path class="d6jc_y31t"/><path class="ce5b6prym"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:danger-twotone" /></template>
