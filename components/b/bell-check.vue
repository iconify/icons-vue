<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lam34zb0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lam34zb0o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bell-check" /></template>
