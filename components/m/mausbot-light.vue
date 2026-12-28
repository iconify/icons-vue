<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pvhqo6bme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="pvhqo6bme"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mausbot-light" /></template>
