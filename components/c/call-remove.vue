<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n97d7xeyd.css';
import '../../css/k/k7x5t9b-j.css';
import '../../css/u/ui4ew1bvn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n97d7xeyd"/><path class="k7x5t9b-j"/><path class="ui4ew1bvn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:call-remove" /></template>
