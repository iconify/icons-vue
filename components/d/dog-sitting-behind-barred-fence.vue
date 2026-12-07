<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jpyhyykyr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="jpyhyykyr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dog-sitting-behind-barred-fence" /></template>
