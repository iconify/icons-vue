<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1jda_tak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="n1jda_tak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:giraffe-behind-barred-fence" /></template>
