<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bkwiiubbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="bkwiiubbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:cell-nuclei" /></template>
