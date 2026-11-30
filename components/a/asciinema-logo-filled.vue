<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qchs8gx2i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qchs8gx2i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:asciinema-logo-filled" /></template>
