<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s4o7-hbay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s4o7-hbay"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:opnsense-logo" /></template>
