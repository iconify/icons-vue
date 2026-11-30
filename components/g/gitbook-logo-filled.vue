<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n5-mnac2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n5-mnac2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gitbook-logo-filled" /></template>
