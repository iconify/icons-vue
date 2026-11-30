<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xfpkz2bke.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="xfpkz2bke"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-middle-left-filled" /></template>
