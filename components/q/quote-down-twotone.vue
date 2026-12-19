<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/amn-08b3j.css';
import '../../css/o/ojlosccou.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/c/c4kvhre8u.css';
import '../../css/p/pnfcfrbkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="amn-08b3j"/><path class="ojlosccou"/><g class="n52mgrb1s"><path class="c4kvhre8u"/><path class="pnfcfrbkq"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:quote-down-twotone" /></template>
