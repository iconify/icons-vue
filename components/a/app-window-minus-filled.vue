<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q7-fpoydz.css';
import '../../css/m/mhso12ngf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="q7-fpoydz"/><path class="mhso12ngf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:app-window-minus-filled" /></template>
