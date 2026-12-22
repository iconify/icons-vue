<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hcx2h9bdz.css';
import '../../css/x/x-fnnlbcj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hcx2h9bdz"/><path class="x-fnnlbcj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:file-input-filled" /></template>
