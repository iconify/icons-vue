<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jtixnbbza.css';
import '../../css/d/dnossusjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jtixnbbza"/><path class="dnossusjh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:user-round-star-filled" /></template>
