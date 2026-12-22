<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g0i02ub4c.css';
import '../../css/y/ylrsvtbio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="g0i02ub4c"/><path class="ylrsvtbio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:nut-off-filled" /></template>
