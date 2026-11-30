<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zeq4flruk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zeq4flruk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:github-logo-filled" /></template>
