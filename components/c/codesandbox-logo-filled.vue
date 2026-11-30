<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a2y11gb1t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a2y11gb1t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codesandbox-logo-filled" /></template>
