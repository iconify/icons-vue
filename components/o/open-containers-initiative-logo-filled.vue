<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y0n4c8bvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y0n4c8bvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:open-containers-initiative-logo-filled" /></template>
