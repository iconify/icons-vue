<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rckfnub-j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rckfnub-j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gitcode-logo" /></template>
