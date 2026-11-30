<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s0rdw9d0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s0rdw9d0o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:buefy-logo-filled" /></template>
