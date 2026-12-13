<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ffnk3qgqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ffnk3qgqn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-curation-light" /></template>
