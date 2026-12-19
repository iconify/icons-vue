<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jobli-buc.css';
import '../../css/z/zwvbygb2y.css';
import '../../css/z/za1bz6b9f.css';
import '../../css/a/ate350gsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jobli-buc"/><path class="zwvbygb2y"/><path class="za1bz6b9f"/><path class="ate350gsr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:heart-add-twotone" /></template>
