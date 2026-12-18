<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cyhcw6bbh.css';
import '../../css/y/y5wxwdbjv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cyhcw6bbh"/><path class="y5wxwdbjv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:building-apartment-two-duo-stroke" /></template>
