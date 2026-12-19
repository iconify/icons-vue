<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lx29ygbok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lx29ygbok"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:droplet-pulse" /></template>
