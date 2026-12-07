<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rvmd01jts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="rvmd01jts"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:bison-behind-barred-fence" /></template>
