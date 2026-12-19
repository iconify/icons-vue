<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/naa2k0b9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="naa2k0b9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:auto-2" /></template>
