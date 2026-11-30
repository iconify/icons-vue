<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/el6b09oip.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="el6b09oip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:eve" /></template>
