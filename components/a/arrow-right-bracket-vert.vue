<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cis7u_jnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cis7u_jnw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-right-bracket-vert" /></template>
