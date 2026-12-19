<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqr_9pbcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fqr_9pbcp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-hash" /></template>
