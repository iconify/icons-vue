<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nff9qcc1u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nff9qcc1u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codestream-logo" /></template>
