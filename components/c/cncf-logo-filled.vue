<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0de2hb0y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0de2hb0y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cncf-logo-filled" /></template>
