<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/md53shndx.css';
import '../../css/o/oku-85buk.css';
import '../../css/s/s9l57730o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="md53shndx"/><rect class="oku-85buk"/><circle class="s9l57730o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-case" /></template>
