<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mgzcxxn6s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mgzcxxn6s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:answer-logo-filled" /></template>
