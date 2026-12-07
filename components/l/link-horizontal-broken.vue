<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sp47o4bmz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sp47o4bmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:link-horizontal-broken" /></template>
