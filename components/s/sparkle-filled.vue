<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/up_kt3bpq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="up_kt3bpq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:sparkle-filled" /></template>
