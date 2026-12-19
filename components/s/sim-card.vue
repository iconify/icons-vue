<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/saxxff1cr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="saxxff1cr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sim-card" /></template>
