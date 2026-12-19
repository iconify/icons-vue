<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nfxo9q3qm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nfxo9q3qm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:maximize-4-bold" /></template>
