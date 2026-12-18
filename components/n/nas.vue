<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i5ruhlb9z.css';
import '../../css/o/ok98w9teo.css';
import '../../css/m/msz3l99dz.css';
import '../../css/n/n79pywbhb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="i5ruhlb9z"/><rect class="ok98w9teo"/><rect class="msz3l99dz"/><circle class="n79pywbhb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:nas" /></template>
