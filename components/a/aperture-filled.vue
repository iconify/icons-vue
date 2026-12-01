<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xok-vu86x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xok-vu86x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:aperture-filled" /></template>
