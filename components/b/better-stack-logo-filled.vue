<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/opr0e2p-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="opr0e2p-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:better-stack-logo-filled" /></template>
