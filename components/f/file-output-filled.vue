<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqvt-8b-n.css';
import '../../css/p/p4y7o9-wg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqvt-8b-n"/><path class="p4y7o9-wg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:file-output-filled" /></template>
