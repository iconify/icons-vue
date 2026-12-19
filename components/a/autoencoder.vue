<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sqii1b4bi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sqii1b4bi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:autoencoder" /></template>
