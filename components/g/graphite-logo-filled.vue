<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ni_tt2lfq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ni_tt2lfq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:graphite-logo-filled" /></template>
