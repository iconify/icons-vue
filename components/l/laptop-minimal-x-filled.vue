<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ir-kh0dyx.css';
import '../../css/k/k20w6-bzv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ir-kh0dyx"/><path clip-rule="evenodd" class="k20w6-bzv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:laptop-minimal-x-filled" /></template>
