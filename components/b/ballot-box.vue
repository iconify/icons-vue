<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nz-3qepfu.css';
import '../../css/n/n5qat5fno.css';
import '../../css/h/h9d075mgd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nz-3qepfu"/><path class="n5qat5fno"/><rect class="h9d075mgd"/><line x1="3" x2="21" y1="14.75" y2="14.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ballot-box" /></template>
