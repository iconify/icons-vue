<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/ba4ks1gjb.css';
import '../../css/v/vfr7rxafb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ba4ks1gjb"/><path class="vfr7rxafb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:calendar-dot-filled" /></template>
