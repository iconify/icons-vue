<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bnjx5gvoo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="bnjx5gvoo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-sigma-filled" /></template>
