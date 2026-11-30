<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dbasvbkbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbasvbkbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:traefik-proxy-logo" /></template>
