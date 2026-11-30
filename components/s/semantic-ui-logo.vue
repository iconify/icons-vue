<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z-pkw4p7i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z-pkw4p7i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:semantic-ui-logo" /></template>
