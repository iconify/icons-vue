<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eetzwsb7i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eetzwsb7i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:table-dictionary-filled" /></template>
