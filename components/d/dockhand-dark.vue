<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/af53s65se.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="af53s65se"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:dockhand-dark" /></template>
