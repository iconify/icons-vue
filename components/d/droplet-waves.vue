<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/suo_fvizp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="suo_fvizp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:droplet-waves" /></template>
