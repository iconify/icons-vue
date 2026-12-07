<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xej7ubc6q.css';
import '../../css/l/llhfdibpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xej7ubc6q"/><path clip-rule="evenodd" class="llhfdibpa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:shuttlecock-filled" /></template>
