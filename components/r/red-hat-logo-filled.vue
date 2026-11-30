<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c0-drfbfc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c0-drfbfc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:red-hat-logo-filled" /></template>
