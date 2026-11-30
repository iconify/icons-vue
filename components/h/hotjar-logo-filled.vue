<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ti1d9jbum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ti1d9jbum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hotjar-logo-filled" /></template>
