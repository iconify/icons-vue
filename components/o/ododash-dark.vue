<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mu3keybqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="mu3keybqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:ododash-dark" /></template>
