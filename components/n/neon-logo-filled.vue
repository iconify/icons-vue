<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hxc4q7bba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hxc4q7bba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:neon-logo-filled" /></template>
