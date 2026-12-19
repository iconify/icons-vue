<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ui-wq0bgj.css';
import '../../css/v/vdfn3ibgu.css';
import '../../css/a/a8835xb0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ui-wq0bgj"/><path class="vdfn3ibgu"/><path class="a8835xb0o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:save-2" /></template>
