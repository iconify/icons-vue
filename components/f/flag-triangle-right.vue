<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w0e_trb2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w0e_trb2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flag-triangle-right" /></template>
