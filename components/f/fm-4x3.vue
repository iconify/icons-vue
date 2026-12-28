<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/loxjsacwk.css';
import '../../css/c/ci3ecjbnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="loxjsacwk"/><path class="ci3ecjbnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:fm-4x3" /></template>
