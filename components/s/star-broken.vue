<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nn8dlbcru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nn8dlbcru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:star-broken" /></template>
