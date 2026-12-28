<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5flmibhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="u5flmibhr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:issued-dark" /></template>
