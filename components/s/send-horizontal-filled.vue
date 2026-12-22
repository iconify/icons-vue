<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lndwa9b9o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lndwa9b9o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:send-horizontal-filled" /></template>
