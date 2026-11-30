<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utkp3zsrg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="utkp3zsrg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lottiefiles-logo-filled" /></template>
