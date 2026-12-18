<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fg902mkec.css';
import '../../css/f/f294_rbid.css';
import '../../css/n/nt07a6bti.css';
import '../../css/w/wrck1ebui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fg902mkec"/><circle class="f294_rbid"/><circle class="nt07a6bti"/><circle class="wrck1ebui"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:jester-hat" /></template>
