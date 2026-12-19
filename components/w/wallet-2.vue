<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nwfuilbsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nwfuilbsr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wallet-2" /></template>
