<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq8adsg0j.css';
import '../../css/z/zw8sw33xh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eq8adsg0j"/><path clip-rule="evenodd" class="zw8sw33xh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:drama-filled" /></template>
