<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k4k4exb0q.css';
import '../../css/b/bcb3273on.css';
import '../../css/k/kjy1ahain.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k4k4exb0q"/><path class="bcb3273on"/><path class="kjy1ahain"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:unlock-twotone" /></template>
