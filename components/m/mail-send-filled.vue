<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t7hd8878l.css';
import '../../css/a/a0ocrlbvc.css';
import '../../css/z/zc_h-6bbl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t7hd8878l"/><path class="a0ocrlbvc"/><path class="zc_h-6bbl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:mail-send-filled" /></template>
