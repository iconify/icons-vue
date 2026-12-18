<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z3ie1gb8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z3ie1gb8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:paw-plus" /></template>
