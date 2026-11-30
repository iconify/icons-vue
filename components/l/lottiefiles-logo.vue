<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq6crwoct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eq6crwoct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lottiefiles-logo" /></template>
