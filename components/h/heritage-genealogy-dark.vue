<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/va6v8obdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="va6v8obdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:heritage-genealogy-dark" /></template>
