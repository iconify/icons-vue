<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/clxpvrbgo.css';
import '../../css/k/knj93qovz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="clxpvrbgo"/><path class="knj93qovz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:tablet-smartphone-filled" /></template>
