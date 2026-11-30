<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u1j7nzxiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1j7nzxiw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:authentik-logo" /></template>
