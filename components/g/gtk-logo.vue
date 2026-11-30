<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fi7nisbvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fi7nisbvs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gtk-logo" /></template>
