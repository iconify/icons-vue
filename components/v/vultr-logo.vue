<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l56hbcb_x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l56hbcb_x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vultr-logo" /></template>
