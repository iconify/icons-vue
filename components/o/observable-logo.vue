<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqf0xibru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fqf0xibru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:observable-logo" /></template>
