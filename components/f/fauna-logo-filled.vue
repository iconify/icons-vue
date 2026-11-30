<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b-r415xnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b-r415xnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fauna-logo-filled" /></template>
