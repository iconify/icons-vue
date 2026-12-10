<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzyy52bkg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pzyy52bkg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-check-bold" /></template>
