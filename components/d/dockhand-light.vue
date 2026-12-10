<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sti8czi6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="sti8czi6j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:dockhand-light" /></template>
