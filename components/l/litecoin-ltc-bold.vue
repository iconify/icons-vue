<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ggbyl2bgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ggbyl2bgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:litecoin-ltc-bold" /></template>
