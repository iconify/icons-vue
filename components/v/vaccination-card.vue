<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtum2dbvw.css';
import '../../css/g/gozt_nb2c.css';
import '../../css/s/s89ori_fr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rtum2dbvw"/><path class="gozt_nb2c"/><line x1="14.75" x2="18.75" y1="8.5" y2="8.5"/><line x1="14.75" x2="17.75" y1="11.5" y2="11.5"/><path class="s89ori_fr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vaccination-card" /></template>
