<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w0coyybho.css';
import '../../css/c/clekb59to.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w0coyybho"/><path class="clekb59to"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-arrow-download-contrast" /></template>
