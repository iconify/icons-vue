<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kv6i54epm.css';
import '../../css/o/o0qkxstkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kv6i54epm"/><path class="o0qkxstkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:laptop-duo-solid" /></template>
