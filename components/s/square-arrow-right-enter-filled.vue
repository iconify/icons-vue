<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ksy67db9a.css';
import '../../css/r/rm5nr-iej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ksy67db9a"/><path class="rm5nr-iej"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-arrow-right-enter-filled" /></template>
