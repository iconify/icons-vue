<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f3frl8bqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f3frl8bqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:confluence-logo-filled" /></template>
