<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/l/l52lz739f.css';
import '../../css/z/zp2qg4bty.css';
import '../../css/a/a5kia-zsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="l52lz739f"/><path class="zp2qg4bty"/></g><path class="a5kia-zsz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-off-contrast" /></template>
