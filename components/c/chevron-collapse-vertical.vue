<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kc5shnbzk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kc5shnbzk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chevron-collapse-vertical" /></template>
