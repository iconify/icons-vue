<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lzpf_xbox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lzpf_xbox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:windows" /></template>
