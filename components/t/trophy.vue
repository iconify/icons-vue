<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b9ifqe9wc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b9ifqe9wc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:trophy" /></template>
