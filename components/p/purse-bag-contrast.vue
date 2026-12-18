<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vs49ztb7h.css';
import '../../css/b/b81i50bei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vs49ztb7h"/><path class="b81i50bei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:purse-bag-contrast" /></template>
