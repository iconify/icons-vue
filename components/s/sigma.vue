<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/abzv4i3wl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="abzv4i3wl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sigma" /></template>
