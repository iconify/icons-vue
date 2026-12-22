<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqw9kcbjf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="fqw9kcbjf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:circle-letter-j-filled" /></template>
