<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bzf7pkbkv.css';
import '../../css/l/l-mfh3bmd.css';
import '../../css/g/gnz711b4w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bzf7pkbkv"/><path class="l-mfh3bmd"/><path class="gnz711b4w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coin-slot" /></template>
