<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mscisxwkl.css';
import '../../css/p/pd16uybps.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="mscisxwkl"/><path class="pd16uybps"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:mail-clock-filled" /></template>
