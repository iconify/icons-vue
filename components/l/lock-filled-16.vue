<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ts013kbmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="ts013kbmp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:lock-filled-16" /></template>
